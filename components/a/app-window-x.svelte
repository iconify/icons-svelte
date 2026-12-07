<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/curou_bcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="curou_bcy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:app-window-x" {...props}></Icon>

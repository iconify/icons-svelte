<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iek-6lbrt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iek-6lbrt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:scroll" {...props}></Icon>

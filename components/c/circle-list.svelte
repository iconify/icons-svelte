<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xzu5ncbmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xzu5ncbmu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:circle-list" {...props}></Icon>

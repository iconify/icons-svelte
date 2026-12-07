<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wf83ikz_w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wf83ikz_w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:baseball" {...props}></Icon>

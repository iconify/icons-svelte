<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ol29ofiip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ol29ofiip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:volcano" {...props}></Icon>

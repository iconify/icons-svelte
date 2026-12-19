<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ol1w8mbsz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ol1w8mbsz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tip-exclamation-mark" {...props}></Icon>

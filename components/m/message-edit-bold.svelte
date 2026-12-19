<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p45w5qbxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p45w5qbxt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-edit-bold" {...props}></Icon>

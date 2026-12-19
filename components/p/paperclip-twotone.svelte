<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ig2evkbii.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ig2evkbii"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:paperclip-twotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vsekr-91b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vsekr-91b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-circle-bold" {...props}></Icon>

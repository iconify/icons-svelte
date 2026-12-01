<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hy-rs06pr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hy-rs06pr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:road-sign-filled" {...props}></Icon>

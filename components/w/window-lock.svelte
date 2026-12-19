<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hiuz1rb0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hiuz1rb0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-lock" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aze4c77lc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aze4c77lc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:buildkite-logo-filled" {...props}></Icon>

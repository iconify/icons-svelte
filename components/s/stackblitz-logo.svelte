<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cov8wkf9e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cov8wkf9e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stackblitz-logo" {...props}></Icon>

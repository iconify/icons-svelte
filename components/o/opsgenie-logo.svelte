<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yny76q3so.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yny76q3so"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:opsgenie-logo" {...props}></Icon>

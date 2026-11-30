<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vdz6luixh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vdz6luixh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fastlane-logo" {...props}></Icon>

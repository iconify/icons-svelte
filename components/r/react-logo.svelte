<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dmwpgmbag.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dmwpgmbag"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:react-logo" {...props}></Icon>

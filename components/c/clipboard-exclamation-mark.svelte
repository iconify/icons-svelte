<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u88x4xoak.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u88x4xoak"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clipboard-exclamation-mark" {...props}></Icon>

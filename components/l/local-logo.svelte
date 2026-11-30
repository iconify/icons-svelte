<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eopy2gbwt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eopy2gbwt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:local-logo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kzq5_hbbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kzq5_hbbv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:docsify-logo" {...props}></Icon>

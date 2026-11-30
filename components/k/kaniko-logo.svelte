<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/na2wl_bqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="na2wl_bqg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kaniko-logo" {...props}></Icon>

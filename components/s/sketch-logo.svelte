<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wrkz_abpu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wrkz_abpu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sketch-logo" {...props}></Icon>

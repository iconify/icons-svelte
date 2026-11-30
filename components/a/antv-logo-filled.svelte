<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bib9ac3fw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bib9ac3fw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:antv-logo-filled" {...props}></Icon>

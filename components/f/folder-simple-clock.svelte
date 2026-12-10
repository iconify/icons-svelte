<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uf0ezt9gq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="uf0ezt9gq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-simple-clock" {...props}></Icon>

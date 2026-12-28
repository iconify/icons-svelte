<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dr8fs_bec.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="dr8fs_bec"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-icon-theme:mediawiki" {...props}></Icon>

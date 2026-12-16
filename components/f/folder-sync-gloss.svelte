<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iayzt3b-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iayzt3b-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-sync-gloss" {...props}></Icon>

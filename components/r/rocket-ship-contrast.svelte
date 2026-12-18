<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rkx1zc34w.css';
import '../../css/z/z68bwob_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rkx1zc34w"/><path class="z68bwob_v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:rocket-ship-contrast" {...props}></Icon>

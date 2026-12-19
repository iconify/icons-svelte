<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bm93t4a5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bm93t4a5r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:database-lightning" {...props}></Icon>

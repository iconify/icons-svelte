<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z49cn4bfs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z49cn4bfs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:brand-arch-linux" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abhheil7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abhheil7q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:oceanbase-logo" {...props}></Icon>

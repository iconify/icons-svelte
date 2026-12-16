<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u02d8hbka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u02d8hbka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-symlink-solid" {...props}></Icon>

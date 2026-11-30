<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zi8drebio.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zi8drebio"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ruff-logo" {...props}></Icon>

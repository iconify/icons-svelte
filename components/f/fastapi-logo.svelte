<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/crpd7g7xp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="crpd7g7xp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fastapi-logo" {...props}></Icon>

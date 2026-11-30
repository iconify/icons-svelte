<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/voc4fibft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="voc4fibft"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:weblate-logo" {...props}></Icon>

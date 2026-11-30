<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oplzbj7wg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oplzbj7wg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:trigram-mountain" {...props}></Icon>

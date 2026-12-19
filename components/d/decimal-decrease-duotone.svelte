<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/siex35bjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary siex35bjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:decimal-decrease-duotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5e-h-bpe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c5e-h-bpe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:voice-translate-solid" {...props}></Icon>

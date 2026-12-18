<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ka027hb4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ka027hb4j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:music-beam-note-solid" {...props}></Icon>

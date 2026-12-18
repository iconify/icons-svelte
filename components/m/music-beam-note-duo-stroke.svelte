<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pz836ibuu.css';
import '../../css/w/wcxfyobvr.css';
import '../../css/d/d6c7fgbua.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pz836ibuu"/><path class="wcxfyobvr"/><path class="d6c7fgbua"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:music-beam-note-duo-stroke" {...props}></Icon>

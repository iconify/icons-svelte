<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fk5n5yg7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fk5n5yg7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:audio-to-music-solid" {...props}></Icon>

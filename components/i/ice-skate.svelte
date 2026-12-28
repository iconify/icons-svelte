<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fplg8fkuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fplg8fkuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:ice-skate" {...props}></Icon>

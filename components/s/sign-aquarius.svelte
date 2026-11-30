<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/orpds5miz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="orpds5miz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:sign-aquarius" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hw7la_bmb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hw7la_bmb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-v" {...props}></Icon>

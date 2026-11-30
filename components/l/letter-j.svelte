<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jssy2ih5l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jssy2ih5l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-j" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lm2mbqbsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lm2mbqbsc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:letter-spacing" {...props}></Icon>

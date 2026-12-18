<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rl7wn-_jw.css';
import '../../css/d/d_rshxbra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rl7wn-_jw"/><path class="d_rshxbra"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pin-duo-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tu1hs3g6z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tu1hs3g6z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:spotify" {...props}></Icon>

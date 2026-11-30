<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jehucxemw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jehucxemw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bem-logo" {...props}></Icon>

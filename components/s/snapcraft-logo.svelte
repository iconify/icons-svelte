<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jtkdclbkc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jtkdclbkc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:snapcraft-logo" {...props}></Icon>

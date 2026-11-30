<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qpm6s_j-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qpm6s_j-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:elm-logo-filled" {...props}></Icon>

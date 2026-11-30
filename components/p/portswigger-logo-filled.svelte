<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pv94g48di.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pv94g48di"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:portswigger-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l17foqbdn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l17foqbdn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zenn-logo-filled" {...props}></Icon>

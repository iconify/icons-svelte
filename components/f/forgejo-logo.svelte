<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sx1mn_b4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sx1mn_b4j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:forgejo-logo" {...props}></Icon>

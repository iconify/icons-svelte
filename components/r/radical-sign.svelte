<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/az5hpgcfw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="az5hpgcfw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:radical-sign" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-3mgwb_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q-3mgwb_f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:haskell-logo" {...props}></Icon>

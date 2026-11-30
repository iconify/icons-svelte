<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eq6crwoct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eq6crwoct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lottiefiles-logo" {...props}></Icon>

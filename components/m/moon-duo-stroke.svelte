<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_0vzzbgn.css';
import '../../css/b/bdi2zxn-x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_0vzzbgn"/><path class="bdi2zxn-x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:moon-duo-stroke" {...props}></Icon>

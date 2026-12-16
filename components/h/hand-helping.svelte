<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f0ksxbcjg.css';
import '../../css/f/fa3ejgiac.css';
import '../../css/u/utegey_8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f0ksxbcjg wm-k"/><path class="fa3ejgiac wm-k"/><path class="utegey_8u wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:hand-helping" {...props}></Icon>

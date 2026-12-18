<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e8y5w0ajp.css';
import '../../css/p/p742_mbmf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e8y5w0ajp"/><path class="p742_mbmf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-circle-duo-stroke" {...props}></Icon>

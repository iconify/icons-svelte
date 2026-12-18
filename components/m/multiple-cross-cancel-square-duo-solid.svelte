<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lr7zz2fgi.css';
import '../../css/y/ymmm4jbqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lr7zz2fgi"/><path class="ymmm4jbqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-square-duo-solid" {...props}></Icon>

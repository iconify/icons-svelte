<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/enwossf3r.css';
import '../../css/y/ymmm4jbqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="enwossf3r"/><path class="ymmm4jbqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-circle-duo-solid" {...props}></Icon>

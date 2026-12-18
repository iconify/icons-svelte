<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k3c2-zbjm.css';
import '../../css/x/xk87__e4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k3c2-zbjm"/><path class="xk87__e4e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:plus-circle-duo-solid" {...props}></Icon>

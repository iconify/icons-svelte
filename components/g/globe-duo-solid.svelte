<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k3c2-zbjm.css';
import '../../css/e/e8o6lzysp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k3c2-zbjm"/><path class="e8o6lzysp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:globe-duo-solid" {...props}></Icon>

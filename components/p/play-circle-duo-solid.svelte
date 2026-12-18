<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k3c2-zbjm.css';
import '../../css/y/ycuvc3x1w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k3c2-zbjm"/><path clip-rule="evenodd" class="ycuvc3x1w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:play-circle-duo-solid" {...props}></Icon>

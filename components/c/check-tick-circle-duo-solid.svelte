<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k3c2-zbjm.css';
import '../../css/i/iev7wk9-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k3c2-zbjm"/><path class="iev7wk9-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-circle-duo-solid" {...props}></Icon>

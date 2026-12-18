<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l5n295b8s.css';
import '../../css/r/rxr7k3blo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="l5n295b8s"/><path class="rxr7k3blo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:floppy-duo-solid" {...props}></Icon>

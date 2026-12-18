<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tthpocfrn.css';
import '../../css/e/ex9hcbb1d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tthpocfrn"/><path class="ex9hcbb1d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:linkedin-duo-stroke" {...props}></Icon>

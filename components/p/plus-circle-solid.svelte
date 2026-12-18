<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ott12mbzj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ott12mbzj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:plus-circle-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ci958qv5r.css';
import '../../css/h/hijqipcep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ci958qv5r"/><path class="hijqipcep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:information-circle-duo-solid" {...props}></Icon>

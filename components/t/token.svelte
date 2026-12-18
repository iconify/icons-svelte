<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hyjvq1bzn.css';
import '../../css/j/jmvm0wb0s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hyjvq1bzn"/><path class="jmvm0wb0s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:token" {...props}></Icon>

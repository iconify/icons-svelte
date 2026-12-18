<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bu075fbfs.css';
import '../../css/d/d_n2cs_bf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bu075fbfs"/><path class="d_n2cs_bf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:key-left-duo-stroke" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6cw6slfp.css';
import '../../css/j/j57hivbxj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6cw6slfp"/><path class="j57hivbxj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cctv-contrast" {...props}></Icon>

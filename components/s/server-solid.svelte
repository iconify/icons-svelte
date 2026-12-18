<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i0si3zi6z.css';
import '../../css/c/ci35j_dvm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="i0si3zi6z"/><path clip-rule="evenodd" class="ci35j_dvm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:server-solid" {...props}></Icon>

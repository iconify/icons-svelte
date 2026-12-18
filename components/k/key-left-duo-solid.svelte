<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eimgb1brm.css';
import '../../css/z/zvow3jbvq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eimgb1brm"/><path class="zvow3jbvq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:key-left-duo-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k1_6c24cg.css';
import '../../css/w/w2stslb4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k1_6c24cg"/><path class="w2stslb4j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:file-duo-stroke" {...props}></Icon>

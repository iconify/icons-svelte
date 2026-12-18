<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x8ilz6bdy.css';
import '../../css/d/d6-wtrbnx.css';
import '../../css/z/z0hx5g0ms.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x8ilz6bdy"/><path class="d6-wtrbnx"/><path class="z0hx5g0ms"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:git-branch-duo-stroke" {...props}></Icon>

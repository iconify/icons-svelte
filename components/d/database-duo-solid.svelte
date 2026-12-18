<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kf_sedcdg.css';
import '../../css/z/zr3m0j8kt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="kf_sedcdg"/><path clip-rule="evenodd" class="zr3m0j8kt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:database-duo-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr3m0j8kt.css';
import '../../css/i/iu_mp3bgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zr3m0j8kt"/><path clip-rule="evenodd" class="iu_mp3bgq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:database-solid" {...props}></Icon>

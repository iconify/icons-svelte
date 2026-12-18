<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zheo48bbw.css';
import '../../css/w/w0ls_nbuy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zheo48bbw"/><path class="w0ls_nbuy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crown-winner-king-duo-solid" {...props}></Icon>

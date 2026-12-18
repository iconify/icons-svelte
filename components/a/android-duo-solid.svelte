<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lxu_jd-zq.css';
import '../../css/t/t-hipq4rl.css';
import '../../css/r/rb2szbcsq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lxu_jd-zq"/><path class="t-hipq4rl"/><path class="rb2szbcsq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:android-duo-solid" {...props}></Icon>

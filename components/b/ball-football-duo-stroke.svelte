<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ueu_ygbzh.css';
import '../../css/w/wfgtpebiq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ueu_ygbzh"/><path class="wfgtpebiq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ball-football-duo-stroke" {...props}></Icon>

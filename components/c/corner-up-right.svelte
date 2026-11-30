<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hzs0_kvgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hzs0_kvgj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-up-right" {...props}></Icon>

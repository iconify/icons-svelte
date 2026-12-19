<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zzkrv7qit.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zzkrv7qit"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:line-point-square" {...props}></Icon>

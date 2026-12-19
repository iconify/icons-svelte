<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sllsj1fcb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sllsj1fcb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:boolean-union" {...props}></Icon>

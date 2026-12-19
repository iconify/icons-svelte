<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xfzsf4jqb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xfzsf4jqb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clipboard-pencil" {...props}></Icon>

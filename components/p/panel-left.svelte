<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/t/tpr7dxbcy.css';
import '../../css/y/yxq8c7uus.css';
import '../../css/p/piv7kq-sb.css';
import '../../css/f/f3_kuk6vb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="tpr7dxbcy wm-shadow"/><path class="wm-shadow yxq8c7uus"/><path class="piv7kq-sb"/><path class="f3_kuk6vb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:panel-left" {...props}></Icon>

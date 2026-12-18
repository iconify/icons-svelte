<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bt1fb2b-p.css';
import '../../css/b/bjnau_7ip.css';
import '../../css/l/ls5jzjbsw.css';
import '../../css/z/zjyowacfw.css';
import '../../css/x/xhowx-bcx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bt1fb2b-p"/><rect class="bjnau_7ip"/><rect class="ls5jzjbsw"/><rect class="zjyowacfw"/><path class="xhowx-bcx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:app-lock" {...props}></Icon>

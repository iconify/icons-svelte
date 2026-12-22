<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/g/goc6awbxh.css';
import '../../css/j/jwd0hgblw.css';
import '../../css/k/kfowjfnxe.css';
import '../../css/d/dnag3_d5u.css';
import '../../css/a/a8hkjef-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="goc6awbxh"/><path class="jwd0hgblw"/><path class="kfowjfnxe"/><path class="dnag3_d5u"/><path class="a8hkjef-j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:mail-x" {...props}></Icon>

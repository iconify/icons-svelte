<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g56tfebny.css';
import '../../css/z/zbymkccfs.css';
import '../../css/r/r-7vfe2by.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g56tfebny"/><path class="zbymkccfs"/><path class="r-7vfe2by"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-twotone" {...props}></Icon>

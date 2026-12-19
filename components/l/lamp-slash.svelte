<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s9nwxrb3i.css';
import '../../css/n/n_mdeccwu.css';
import '../../css/e/ea6qdgbrb.css';
import '../../css/q/qkrtrqibz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s9nwxrb3i"/><path class="n_mdeccwu"/><path class="ea6qdgbrb"/><path class="qkrtrqibz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lamp-slash" {...props}></Icon>

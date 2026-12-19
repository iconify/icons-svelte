<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tcws3kbeu.css';
import '../../css/u/uaz4ezpye.css';
import '../../css/l/lblxk3kne.css';
import '../../css/h/h5carrilg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tcws3kbeu"/><path class="uaz4ezpye"/><path class="lblxk3kne"/><path class="h5carrilg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:empty-wallet-twotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/br1-_bbeu.css';
import '../../css/t/tk1fo6bip.css';
import '../../css/m/mydt7cn4c.css';
import '../../css/g/gjl19fbpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="br1-_bbeu"/><path class="tk1fo6bip"/><path class="mydt7cn4c"/><path class="gjl19fbpb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:gallery-favorite" {...props}></Icon>

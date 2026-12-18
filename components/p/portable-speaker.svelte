<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/krcycpb4y.css';
import '../../css/o/owc8tuejm.css';
import '../../css/v/v81fvrbab.css';
import '../../css/x/xwp5w94ry.css';
import '../../css/i/imakclbbz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="krcycpb4y"/><path class="owc8tuejm"/><circle class="v81fvrbab"/><circle class="xwp5w94ry"/><circle class="imakclbbz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:portable-speaker" {...props}></Icon>

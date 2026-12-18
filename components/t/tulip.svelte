<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dgkriibzp.css';
import '../../css/n/n_rdkpbzx.css';
import '../../css/y/y7ois6b7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dgkriibzp"/><path class="n_rdkpbzx"/><line x1="12" x2="12" y1="14.75" y2="21"/><path class="y7ois6b7k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tulip" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hiwbs8bkj.css';
import '../../css/w/woemp4b5w.css';
import '../../css/k/kqdcrpbqx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hiwbs8bkj"/><line x1="3" x2="11" y1="6.25" y2="6.25"/><rect class="woemp4b5w"/><line x1="13" x2="21" y1="16.75" y2="16.75"/><path class="kqdcrpbqx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:schema" {...props}></Icon>

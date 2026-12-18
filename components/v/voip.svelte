<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hgi6rxzak.css';
import '../../css/f/fr4yr5byf.css';
import '../../css/j/j8v9l-_mn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hgi6rxzak"/><circle class="fr4yr5byf"/><line x1="12.5" x2="21" y1="7.25" y2="7.25"/><path class="j8v9l-_mn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:voip" {...props}></Icon>

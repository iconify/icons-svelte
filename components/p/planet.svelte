<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v90gbqbox.css';
import '../../css/b/b9lo9ab8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="v90gbqbox"/><path class="b9lo9ab8t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:planet" {...props}></Icon>

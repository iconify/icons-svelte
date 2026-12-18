<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4s3dlzse.css';
import '../../css/b/b0b7c8bch.css';
import '../../css/g/g6voyjq6t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4s3dlzse"/><path class="b0b7c8bch"/><path class="g6voyjq6t"/><line x1="9" x2="15" y1="7.5" y2="7.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:repo" {...props}></Icon>

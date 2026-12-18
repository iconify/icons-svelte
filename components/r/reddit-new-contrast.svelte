<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/w/wroxl0bch.css';
import '../../css/x/xue88rbpl.css';
import '../../css/m/mlmp5cb5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="wroxl0bch"/><path class="xue88rbpl"/></g><path class="mlmp5cb5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:reddit-new-contrast" {...props}></Icon>

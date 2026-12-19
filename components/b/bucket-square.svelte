<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v6cj2frrm.css';
import '../../css/j/j5zvzo6ee.css';
import '../../css/s/sw3uv3bzf.css';
import '../../css/j/j58lbob9q.css';
import '../../css/v/v2cmpqgbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v6cj2frrm"/><path class="j5zvzo6ee"/><path class="sw3uv3bzf"/><path class="j58lbob9q"/><path class="v2cmpqgbf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bucket-square" {...props}></Icon>

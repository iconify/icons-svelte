<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/ql9w4rbqj.css';
import '../../css/c/c-xjqg92t.css';
import '../../css/w/wj-sklbxy.css';
import '../../css/i/ijrtv7bgq.css';
import '../../css/a/apiw5qbyf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ql9w4rbqj"/><path class="c-xjqg92t"/><path class="wj-sklbxy"/><path class="ijrtv7bgq"/><path class="apiw5qbyf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:database-check" {...props}></Icon>

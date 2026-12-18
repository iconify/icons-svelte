<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lj0yk2q5n.css';
import '../../css/u/u9k3lw09c.css';
import '../../css/a/axu0v0_gj.css';
import '../../css/o/o8eeyqgyw.css';
import '../../css/e/ekpcpkc0m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lj0yk2q5n"/><path class="u9k3lw09c"/><path class="axu0v0_gj"/><path class="o8eeyqgyw"/><path class="ekpcpkc0m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:maximize-circle" {...props}></Icon>

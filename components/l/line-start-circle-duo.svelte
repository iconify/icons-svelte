<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k6eooaceg.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/objc66bfc.css';
import '../../css/a/atlg7hbhe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k6eooaceg secondary"/><g class="dt0cm9dhy primary"><path class="objc66bfc"/><path class="atlg7hbhe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:line-start-circle-duo" {...props}></Icon>

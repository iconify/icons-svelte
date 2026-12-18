<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/g/gp0egaclj.css';
import '../../css/a/adkzc8bbj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><circle class="m4l-9ybuj"/><circle class="gp0egaclj"/><path class="adkzc8bbj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:robot-vacuum" {...props}></Icon>

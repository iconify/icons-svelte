<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/h/hbcjzqbyf.css';
import '../../css/u/u5w1th0db.css';
import '../../css/p/p6fmyxbzp.css';
import '../../css/v/vnxlet0zz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="hbcjzqbyf"/><path class="u5w1th0db"/><path class="p6fmyxbzp"/><path class="vnxlet0zz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:message-programming" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/a/a72ax3b1p.css';
import '../../css/v/vu0qvbbbp.css';
import '../../css/p/pd6e0tbfj.css';
import '../../css/j/jd1kfnb7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="a72ax3b1p"/><path class="vu0qvbbbp"/></g><path class="pd6e0tbfj"/><path class="jd1kfnb7r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-ethereum-contrast" {...props}></Icon>
